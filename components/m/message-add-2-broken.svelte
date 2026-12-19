<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/p1dxnpbmk.css';
import '../../css/v/vy7-mmb-p.css';
import '../../css/v/v0vr5sxho.css';
import '../../css/s/s-4a-mdex.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p1dxnpbmk"/><path class="vy7-mmb-p"/><path class="v0vr5sxho"/><path class="s-4a-mdex"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-add-2-broken" {...props}></Icon>
