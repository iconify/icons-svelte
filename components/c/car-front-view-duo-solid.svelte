<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/heswl2b3t.css';
import '../../css/k/ktu3cgbos.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="heswl2b3t"/><path clip-rule="evenodd" class="ktu3cgbos"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:car-front-view-duo-solid" {...props}></Icon>
