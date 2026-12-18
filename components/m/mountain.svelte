<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kq30lgttv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kq30lgttv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:mountain" {...props}></Icon>
