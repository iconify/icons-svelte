<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/e48yfbc5t.css';
import '../../css/a/ath5u6ydn.css';
import '../../css/a/ame31xb3f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e48yfbc5t"/><path class="ath5u6ydn"/><path class="ame31xb3f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-text-bulk" {...props}></Icon>
