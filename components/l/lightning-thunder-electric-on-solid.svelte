<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i_zf9tbju.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i_zf9tbju"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:lightning-thunder-electric-on-solid" {...props}></Icon>
