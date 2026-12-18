<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xjwwpwbdu.css';
import '../../css/f/fwxaodbab.css';
import '../../css/a/a6ww7hu6w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xjwwpwbdu"/><path class="fwxaodbab"/><path class="a6ww7hu6w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:share" {...props}></Icon>
