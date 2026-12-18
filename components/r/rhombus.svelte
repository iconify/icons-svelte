<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h-tigdzdn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h-tigdzdn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:rhombus" {...props}></Icon>
