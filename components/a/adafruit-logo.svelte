<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n2fmr7jnp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n2fmr7jnp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:adafruit-logo" {...props}></Icon>
