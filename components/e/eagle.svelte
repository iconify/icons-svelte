<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pxquyyh7a.css';
import '../../css/x/xfkax_bmt.css';
import '../../css/a/as_v4u2fs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pxquyyh7a"/><circle class="xfkax_bmt"/><path class="as_v4u2fs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:eagle" {...props}></Icon>
