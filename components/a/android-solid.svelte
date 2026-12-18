<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ob-nkobku.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ob-nkobku"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:android-solid" {...props}></Icon>
