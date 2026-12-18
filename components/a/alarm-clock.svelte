<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vbgv5hbgu.css';
import '../../css/a/ag0qfytky.css';
import '../../css/x/xhfw6zb5d.css';
import '../../css/r/rzd9cecwc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vbgv5hbgu"/><path class="ag0qfytky"/><path class="xhfw6zb5d"/><path class="rzd9cecwc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:alarm-clock" {...props}></Icon>
