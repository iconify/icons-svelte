<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/miu4g5bdd.css';
import '../../css/c/c2szncbdo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="miu4g5bdd"/><path class="c2szncbdo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:database-duo-stroke" {...props}></Icon>
