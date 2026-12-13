<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y76bq2bns.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y76bq2bns"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:paypal-solid" {...props}></Icon>
