<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fj-6xh4wb.css';
import '../../css/b/bgadcnt-d.css';
import '../../css/c/cyiy-wypo.css';
import '../../css/z/za-229b7o.css';
import '../../css/e/eia17o8tu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><g class="fj-6xh4wb"><path class="bgadcnt-d"/><path class="cyiy-wypo"/></g><path class="za-229b7o"/><path class="eia17o8tu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:cloud-add-twotone" {...props}></Icon>
