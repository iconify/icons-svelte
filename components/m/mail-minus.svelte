<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/i/i19j2q5wu.css';
import '../../css/o/oy3ypab2r.css';
import '../../css/h/hmgi65bke.css';
import '../../css/p/pv-sp4btb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="i19j2q5wu"/><path class="oy3ypab2r"/><path class="hmgi65bke"/><path class="pv-sp4btb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:mail-minus" {...props}></Icon>
