<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jwsaofb9e.css';
import '../../css/q/qy37gyb6a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jwsaofb9e"/><path class="qy37gyb6a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:coffee-cup-01-contrast" {...props}></Icon>
