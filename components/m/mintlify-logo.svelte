<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jkh_vobqp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jkh_vobqp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mintlify-logo" {...props}></Icon>
