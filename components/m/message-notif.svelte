<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/guj7yd9gg.css';
import '../../css/t/tx50ajbmf.css';
import '../../css/d/da4pueb-l.css';
import '../../css/d/d0355ac2a.css';
import '../../css/f/fzenas9bs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="guj7yd9gg"/><path class="tx50ajbmf"/><path class="da4pueb-l"/><path class="d0355ac2a"/><path class="fzenas9bs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-notif" {...props}></Icon>
