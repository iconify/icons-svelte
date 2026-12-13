<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/ze79liwrt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="primary ze79liwrt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:stripe-duotone" {...props}></Icon>
