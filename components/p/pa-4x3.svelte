<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5vgbcb_s.css';
import '../../css/s/sv1dokbag.css';
import '../../css/t/tt_6b6y5h.css';
import '../../css/p/py-3bmi6s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="y5vgbcb_s"/><path class="sv1dokbag"/><path class="tt_6b6y5h"/><path class="py-3bmi6s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:pa-4x3" {...props}></Icon>
