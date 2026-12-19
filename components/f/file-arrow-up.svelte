<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/surf49bpa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="surf49bpa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-arrow-up" {...props}></Icon>
