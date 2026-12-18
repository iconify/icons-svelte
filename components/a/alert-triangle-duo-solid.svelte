<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zzbrkzbed.css';
import '../../css/z/z1kt05m3v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zzbrkzbed"/><path class="z1kt05m3v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:alert-triangle-duo-solid" {...props}></Icon>
