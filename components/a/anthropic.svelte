<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mme3zerql.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mme3zerql"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:anthropic" {...props}></Icon>
