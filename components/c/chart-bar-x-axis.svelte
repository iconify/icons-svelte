<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vzqn5obys.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vzqn5obys"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:chart-bar-x-axis" {...props}></Icon>
