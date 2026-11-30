<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ia-1onu6r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ia-1onu6r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nestjs-logo-filled" {...props}></Icon>
