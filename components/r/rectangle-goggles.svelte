<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ya9u0vbvn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ya9u0vbvn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rectangle-goggles" {...props}></Icon>
