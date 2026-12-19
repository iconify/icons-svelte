<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/v/vi2w-8bpg.css';
import '../../css/a/adm5quhcn.css';
import '../../css/s/s6utxy02y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><g class="n52mgrb1s"><path class="vi2w-8bpg"/><path class="adm5quhcn"/></g><path class="s6utxy02y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:box-twotone" {...props}></Icon>
