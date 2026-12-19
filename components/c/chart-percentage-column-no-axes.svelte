<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qz9cvkb8x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qz9cvkb8x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-percentage-column-no-axes" {...props}></Icon>
