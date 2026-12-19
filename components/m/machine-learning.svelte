<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h7w4j74ex.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h7w4j74ex"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:machine-learning" {...props}></Icon>
