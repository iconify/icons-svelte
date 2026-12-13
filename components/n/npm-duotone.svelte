<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bewfk3b5c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bewfk3b5c primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:npm-duotone" {...props}></Icon>
