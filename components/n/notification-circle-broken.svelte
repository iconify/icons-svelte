<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c0sa_1byi.css';
import '../../css/q/qt2dneb-h.css';
import '../../css/v/vyfji4bej.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c0sa_1byi"/><path class="qt2dneb-h"/><path class="vyfji4bej"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:notification-circle-broken" {...props}></Icon>
