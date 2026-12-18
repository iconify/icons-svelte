<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d7c-z6_6e.css';
import '../../css/e/eivnb-q9n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d7c-z6_6e"/><path class="eivnb-q9n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:phone-duo-solid" {...props}></Icon>
