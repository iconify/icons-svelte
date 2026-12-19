<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/c1gmvpbxq.css';
import '../../css/s/skvdzbm-e.css';
import '../../css/a/ad0gtacjj.css';
import '../../css/f/f2km7trnf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c1gmvpbxq"/><path class="skvdzbm-e"/><path class="ad0gtacjj"/><path class="f2km7trnf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:emoji-normal-bulk" {...props}></Icon>
