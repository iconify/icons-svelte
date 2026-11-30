<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ol8r4_bie.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ol8r4_bie"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:planet-jupiter" {...props}></Icon>
