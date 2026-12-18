<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oios05wsy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oios05wsy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:alert-circle-solid" {...props}></Icon>
