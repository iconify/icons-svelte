<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pbx0h37xz.css';
import '../../css/l/lrfa1f20d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="pbx0h37xz"/><path class="lrfa1f20d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:heart-duo-solid" {...props}></Icon>
