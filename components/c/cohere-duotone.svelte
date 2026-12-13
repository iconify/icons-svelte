<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bl32ilbgq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bl32ilbgq primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:cohere-duotone" {...props}></Icon>
