<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j788r5bsl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="j788r5bsl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:battery-three-cell-solid" {...props}></Icon>
