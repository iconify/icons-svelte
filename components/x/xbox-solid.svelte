<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jnpfk7bpo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jnpfk7bpo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:xbox-solid" {...props}></Icon>
