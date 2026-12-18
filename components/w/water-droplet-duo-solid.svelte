<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m5a8uxbxd.css';
import '../../css/y/yi6v78vup.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="m5a8uxbxd"/><path class="yi6v78vup"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:water-droplet-duo-solid" {...props}></Icon>
