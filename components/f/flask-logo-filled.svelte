<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pdzig8btx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pdzig8btx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:flask-logo-filled" {...props}></Icon>
