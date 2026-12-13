<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cchq9zagx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cchq9zagx primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:paypal-duotone" {...props}></Icon>
