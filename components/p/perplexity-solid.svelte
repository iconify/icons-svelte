<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f8pa23bfh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f8pa23bfh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:perplexity-solid" {...props}></Icon>
