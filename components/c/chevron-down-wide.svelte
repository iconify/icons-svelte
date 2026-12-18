<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f4u66hiyi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f4u66hiyi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:chevron-down-wide" {...props}></Icon>
