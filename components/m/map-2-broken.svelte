<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/cbmbppteh.css';
import '../../css/e/egxw8nbcn.css';
import '../../css/b/bhcnj9bmi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cbmbppteh"/><path class="egxw8nbcn"/><path class="bhcnj9bmi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:map-2-broken" {...props}></Icon>
