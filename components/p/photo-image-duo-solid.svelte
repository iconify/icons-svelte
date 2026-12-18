<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e8mlihbci.css';
import '../../css/n/no5pa-b4b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e8mlihbci"/><path clip-rule="evenodd" class="no5pa-b4b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:photo-image-duo-solid" {...props}></Icon>
