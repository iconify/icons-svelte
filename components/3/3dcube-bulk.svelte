<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/gqw3n3b-d.css';
import '../../css/y/ypczafbgn.css';
import '../../css/p/pqxjsqbre.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gqw3n3b-d"/><path class="ypczafbgn"/><path class="pqxjsqbre"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:3dcube-bulk" {...props}></Icon>
