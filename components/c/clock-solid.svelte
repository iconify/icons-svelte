<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kb70wf49g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="kb70wf49g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:clock-solid" {...props}></Icon>
