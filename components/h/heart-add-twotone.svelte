<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jobli-buc.css';
import '../../css/z/zwvbygb2y.css';
import '../../css/z/za1bz6b9f.css';
import '../../css/a/ate350gsr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jobli-buc"/><path class="zwvbygb2y"/><path class="za1bz6b9f"/><path class="ate350gsr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:heart-add-twotone" {...props}></Icon>
