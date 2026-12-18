<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ots-o6fqn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ots-o6fqn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-right-solid" {...props}></Icon>
