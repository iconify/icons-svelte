<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/ccmyd6bzy.css';
import '../../css/o/ojv2i-bxi.css';
import '../../css/o/o2446pryt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ccmyd6bzy"/><path class="ojv2i-bxi"/><path class="o2446pryt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:text" {...props}></Icon>
