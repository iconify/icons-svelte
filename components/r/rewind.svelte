<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mc8q-cc4i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mc8q-cc4i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rewind" {...props}></Icon>
