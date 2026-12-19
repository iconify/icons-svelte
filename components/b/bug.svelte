<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ih1-hybfj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ih1-hybfj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bug" {...props}></Icon>
