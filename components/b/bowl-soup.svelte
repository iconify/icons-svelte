<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s793eqbam.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s793eqbam"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bowl-soup" {...props}></Icon>
