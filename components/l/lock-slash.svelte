<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wc6_v9b8s.css';
import '../../css/k/kqazvfb_u.css';
import '../../css/l/l500k9rea.css';
import '../../css/r/rsrhfac5n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wc6_v9b8s"/><path class="kqazvfb_u"/><path class="l500k9rea"/><path class="rsrhfac5n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:lock-slash" {...props}></Icon>
