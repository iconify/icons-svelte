<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/akry2hopr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="akry2hopr primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:android-duotone" {...props}></Icon>
