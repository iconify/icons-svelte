<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qgilszb9c.css';
import '../../css/y/y_a-d9e2p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qgilszb9c"/><path class="y_a-d9e2p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-up-duo-solid" {...props}></Icon>
