<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/glnzxlb8t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="glnzxlb8t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-key" {...props}></Icon>
