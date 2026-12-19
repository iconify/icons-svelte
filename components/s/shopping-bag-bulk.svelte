<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/pkl8h4b4r.css';
import '../../css/w/wtfbqjare.css';
import '../../css/m/mzyfti5kn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="pkl8h4b4r"/><path class="wtfbqjare"/><path class="mzyfti5kn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shopping-bag-bulk" {...props}></Icon>
