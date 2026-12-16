<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dx2tnnbld.css';
import '../../css/t/t0xlz7zgs.css';
import '../../css/x/xbl9q9bgm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dx2tnnbld"/><path class="t0xlz7zgs"/><path class="xbl9q9bgm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:mail-setting-01" {...props}></Icon>
