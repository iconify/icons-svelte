<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/we8s-ldoq.css';
import '../../css/v/v9po4wj4z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="we8s-ldoq"/><path class="v9po4wj4z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:thumb-reaction-like-duo-stroke" {...props}></Icon>
