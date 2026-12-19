<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z75v7ub3f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z75v7ub3f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-time" {...props}></Icon>
