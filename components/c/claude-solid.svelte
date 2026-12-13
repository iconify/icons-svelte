<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l91y7gbtm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l91y7gbtm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:claude-solid" {...props}></Icon>
