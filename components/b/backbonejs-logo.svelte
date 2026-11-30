<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i2ba--8zm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i2ba--8zm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:backbonejs-logo" {...props}></Icon>
