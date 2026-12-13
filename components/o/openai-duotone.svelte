<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nci23-b_x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nci23-b_x primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:openai-duotone" {...props}></Icon>
