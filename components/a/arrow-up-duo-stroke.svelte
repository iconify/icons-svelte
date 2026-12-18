<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b9jai66rx.css';
import '../../css/k/kl6y_kani.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b9jai66rx"/><path class="kl6y_kani"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-up-duo-stroke" {...props}></Icon>
