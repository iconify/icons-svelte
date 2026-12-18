<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ea2suvouv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ea2suvouv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:currency-sign-dollar" {...props}></Icon>
