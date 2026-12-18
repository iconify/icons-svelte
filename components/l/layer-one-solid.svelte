<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tb2nuqkfk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tb2nuqkfk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:layer-one-solid" {...props}></Icon>
