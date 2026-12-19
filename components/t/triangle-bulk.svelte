<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/uf8g7wprl.css';
import '../../css/j/jig8jqb4n.css';
import '../../css/b/bieh8y2_z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="uf8g7wprl"/><path class="jig8jqb4n"/><path class="bieh8y2_z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:triangle-bulk" {...props}></Icon>
