<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j8sbe7beq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j8sbe7beq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:house-plus-center" {...props}></Icon>
