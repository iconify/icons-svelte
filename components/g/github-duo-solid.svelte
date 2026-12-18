<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qu40oq-fn.css';
import '../../css/i/iqdelubee.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qu40oq-fn"/><path class="iqdelubee"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:github-duo-solid" {...props}></Icon>
