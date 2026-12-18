<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9tr6bcfx.css';
import '../../css/o/or2yi9kkt.css';
import '../../css/a/a0k-fpuzx.css';
import '../../css/y/yrilx3ngd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="or2yi9kkt"/><path class="a0k-fpuzx"/><path class="yrilx3ngd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:message-question" {...props}></Icon>
