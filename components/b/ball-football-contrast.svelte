<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wox5qwzdp.css';
import '../../css/k/k8i-txbqo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wox5qwzdp"/><path class="k8i-txbqo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:ball-football-contrast" {...props}></Icon>
