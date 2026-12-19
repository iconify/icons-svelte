<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pp5p-ubxr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pp5p-ubxr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-gem" {...props}></Icon>
