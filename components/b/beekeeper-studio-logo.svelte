<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sdb7tbvet.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sdb7tbvet"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:beekeeper-studio-logo" {...props}></Icon>
