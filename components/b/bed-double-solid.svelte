<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b-e9q7nan.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b-e9q7nan"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:bed-double-solid" {...props}></Icon>
