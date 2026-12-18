<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ka1azfbog.css';
import '../../css/n/nvse__bpo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ka1azfbog"/><path clip-rule="evenodd" class="nvse__bpo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:notification-bell-on-duo-stroke" {...props}></Icon>
