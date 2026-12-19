<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pm8y_ob7m.css';
import '../../css/l/l6pyfx4-o.css';
import '../../css/z/z6dpbvier.css';
import '../../css/z/zcn-u2bvi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pm8y_ob7m"/><path class="l6pyfx4-o"/><path class="z6dpbvier"/><path class="zcn-u2bvi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:slider-twotone" {...props}></Icon>
