<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/siq-9vqri.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="siq-9vqri"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:paintbrush" {...props}></Icon>
