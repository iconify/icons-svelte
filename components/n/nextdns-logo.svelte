<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jcs_hn9tf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jcs_hn9tf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nextdns-logo" {...props}></Icon>
