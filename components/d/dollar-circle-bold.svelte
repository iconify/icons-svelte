<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/y/y4bk6ebwq.css';
import '../../css/m/m80kmccgb.css';
import '../../css/r/rdyzrmbis.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="y4bk6ebwq"/><path class="m80kmccgb"/><path class="rdyzrmbis"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:dollar-circle-bold" {...props}></Icon>
