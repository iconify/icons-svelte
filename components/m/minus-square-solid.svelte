<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/swfhx5bqf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="swfhx5bqf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:minus-square-solid" {...props}></Icon>
