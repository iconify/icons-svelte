<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cdzablb1r.css';
import '../../css/h/h896--bkz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cdzablb1r"/><path class="h896--bkz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:apple-logo-duo-solid" {...props}></Icon>
