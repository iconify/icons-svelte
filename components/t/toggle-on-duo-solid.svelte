<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x_zjlfn6c.css';
import '../../css/q/qr002p49o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="x_zjlfn6c"/><path clip-rule="evenodd" class="qr002p49o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:toggle-on-duo-solid" {...props}></Icon>
