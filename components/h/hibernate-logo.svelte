<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/icfz8gbpi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="icfz8gbpi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hibernate-logo" {...props}></Icon>
