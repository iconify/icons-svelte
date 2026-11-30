<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cjdn7hb3x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cjdn7hb3x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:plane" {...props}></Icon>
