<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/ve18n9sfg.css';
import '../../css/d/dwyc1ouys.css';
import '../../css/w/wdwwrzq5a.css';
import '../../css/a/am7e-zb7u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ve18n9sfg"/><path class="dwyc1ouys"/><path class="wdwwrzq5a"/><path class="am7e-zb7u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:backup-clock" {...props}></Icon>
