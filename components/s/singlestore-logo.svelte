<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jpoe0gsdj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jpoe0gsdj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:singlestore-logo" {...props}></Icon>
