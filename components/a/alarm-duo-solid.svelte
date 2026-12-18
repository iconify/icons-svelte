<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pca9qnbxt.css';
import '../../css/a/am1rk0b6b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pca9qnbxt"/><path class="am1rk0b6b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:alarm-duo-solid" {...props}></Icon>
