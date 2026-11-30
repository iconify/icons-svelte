<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kbo51o26x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kbo51o26x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:corner-left-up" {...props}></Icon>
