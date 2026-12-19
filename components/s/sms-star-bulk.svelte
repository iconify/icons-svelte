<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/w/w64jq39kq.css';
import '../../css/g/gjbj12hrt.css';
import '../../css/l/lyw5ijy4a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="w64jq39kq"/><path class="gjbj12hrt"/><path class="lyw5ijy4a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sms-star-bulk" {...props}></Icon>
