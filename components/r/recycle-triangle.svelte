<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/si0b0lb7t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="si0b0lb7t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:recycle-triangle" {...props}></Icon>
