<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pk25pv9vi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pk25pv9vi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:square-arrow-down-right-exit" {...props}></Icon>
