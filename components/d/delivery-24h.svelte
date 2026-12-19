<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a_zh5b6rb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a_zh5b6rb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:delivery-24h" {...props}></Icon>
