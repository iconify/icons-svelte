<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zdwfls80n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zdwfls80n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-big-right-solid" {...props}></Icon>
