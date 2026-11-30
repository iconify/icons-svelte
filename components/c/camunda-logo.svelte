<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xej3s5b-e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xej3s5b-e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:camunda-logo" {...props}></Icon>
