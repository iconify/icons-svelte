<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qw6i6cbdk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="qw6i6cbdk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:spotify-solid" {...props}></Icon>
