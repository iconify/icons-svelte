<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/ti_9i7bjn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="primary ti_9i7bjn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:xbox-duotone" {...props}></Icon>
