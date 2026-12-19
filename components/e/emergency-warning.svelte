<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aycv1qctv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aycv1qctv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:emergency-warning" {...props}></Icon>
