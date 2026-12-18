<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zirun2l6k.css';
import '../../css/y/yas3cjbhw.css';
import '../../css/k/ky97xbx_w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zirun2l6k"/><path class="yas3cjbhw"/><path class="ky97xbx_w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:tv-duo-solid" {...props}></Icon>
