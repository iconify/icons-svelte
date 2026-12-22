<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/a/axm0etb0s.css';
import '../../css/r/rro4o4b1g.css';
import '../../css/l/loro8z0lr.css';
import '../../css/o/o2gfuebkg.css';
import '../../css/a/aonux2bnu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="axm0etb0s"/><path class="rro4o4b1g"/><path class="loro8z0lr"/><path class="o2gfuebkg"/><path class="aonux2bnu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:folder-box-duotone" {...props}></Icon>
