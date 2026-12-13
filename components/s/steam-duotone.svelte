<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jkli0hbjy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jkli0hbjy primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:steam-duotone" {...props}></Icon>
