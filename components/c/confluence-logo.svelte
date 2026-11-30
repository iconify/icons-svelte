<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gda95_2-f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gda95_2-f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:confluence-logo" {...props}></Icon>
