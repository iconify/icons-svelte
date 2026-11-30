<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ktdy47b6c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ktdy47b6c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:puppet-logo-filled" {...props}></Icon>
