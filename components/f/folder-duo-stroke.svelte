<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cwrerl36a.css';
import '../../css/s/s7pkstbec.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cwrerl36a"/><path class="s7pkstbec"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:folder-duo-stroke" {...props}></Icon>
